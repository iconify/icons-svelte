<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/j/j2e0cendo.css';
import '../../css/h/hunqt3bzn.css';
import '../../css/i/i4lt7z0ex.css';
import '../../css/q/q1n_r8rhg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="j2e0cendo"/><path class="hunqt3bzn"/><path class="i4lt7z0ex"/><path class="q1n_r8rhg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:test-tube-2-duotone" {...props}></Icon>
