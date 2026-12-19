<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qucb05bft.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qucb05bft"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:uikit-breadcrumb" {...props}></Icon>
