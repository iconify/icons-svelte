<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/eula_ubzl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="eula_ubzl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-block-align-vert-center" {...props}></Icon>
