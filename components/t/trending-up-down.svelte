<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rfmg5byfu.css';
import '../../css/w/wq7v63kou.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="rfmg5byfu wm-k"/><path class="wm-a wq7v63kou"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-bauhaus:trending-up-down" {...props}></Icon>
