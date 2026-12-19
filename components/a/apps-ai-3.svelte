<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/m0d5a70fb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m0d5a70fb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:apps-ai-3" {...props}></Icon>
