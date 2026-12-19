<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h9pl1_k2f.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="h9pl1_k2f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:file-arrow-down-center-corner" {...props}></Icon>
