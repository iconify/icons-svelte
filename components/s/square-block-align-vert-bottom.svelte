<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xtdxk8oqi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xtdxk8oqi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-block-align-vert-bottom" {...props}></Icon>
