<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/c5288c_dm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="c5288c_dm"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:rectangle-image-ai" {...props}></Icon>
