<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/i/i0l65rb9b.css';
import '../../css/k/kgbjr2bfs.css';
import '../../css/w/was8753xj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="i0l65rb9b"/><path class="kgbjr2bfs"/><path class="was8753xj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:pen-tool-duotone" {...props}></Icon>
