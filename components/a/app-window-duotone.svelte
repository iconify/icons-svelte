<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ft5dv1b6b.css';
import '../../css/n/naire2b2z.css';
import '../../css/y/y5__e6bnu.css';
import '../../css/t/tazgthb2z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="naire2b2z"/><path class="y5__e6bnu"/><path class="tazgthb2z"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:app-window-duotone" {...props}></Icon>
