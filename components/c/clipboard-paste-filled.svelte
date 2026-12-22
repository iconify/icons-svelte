<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d3fze5_8m.css';
import '../../css/j/jaav0sbqu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="d3fze5_8m"/><path class="jaav0sbqu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:clipboard-paste-filled" {...props}></Icon>
