<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c2ok8p9dn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c2ok8p9dn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:apps-circle-plus" {...props}></Icon>
