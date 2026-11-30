<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/l/lamssnihi.css';
import '../../css/z/zrux1pp9k.css';
import '../../css/e/e1pnikpwy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="lamssnihi"/><path class="zrux1pp9k"/><path class="e1pnikpwy"/><path class="lamssnihi"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:octagon-pause-duotone" {...props}></Icon>
