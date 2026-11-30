<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/y/ymqby9u-z.css';
import '../../css/i/i6f--khoc.css';
import '../../css/r/r9r2exbuw.css';
import '../../css/b/bos0j4biy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ymqby9u-z"/><path class="i6f--khoc"/><path class="r9r2exbuw"/><path class="bos0j4biy"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:signature-duotone" {...props}></Icon>
