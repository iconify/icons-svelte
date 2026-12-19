<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jrs8i6w-y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="jrs8i6w-y"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:rectangle-image-big-arrow-left" {...props}></Icon>
