<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kazw7cbgo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kazw7cbgo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-image-2-ai" {...props}></Icon>
