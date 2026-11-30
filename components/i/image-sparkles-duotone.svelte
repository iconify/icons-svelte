<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/e/e-432ob4k.css';
import '../../css/s/s1gwt6bfx.css';
import '../../css/w/wh544ugln.css';
import '../../css/h/hdetc7bph.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="e-432ob4k"/><path class="s1gwt6bfx"/><path class="wh544ugln"/><path class="hdetc7bph"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:image-sparkles-duotone" {...props}></Icon>
