<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/q/qc-qo0m-p.css';
import '../../css/j/jkrwni91h.css';
import '../../css/k/kyegy4w7z.css';
import '../../css/z/zj7k2wm3l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="qc-qo0m-p"/><path class="jkrwni91h"/><path class="kyegy4w7z"/><path class="qc-qo0m-p"/><path class="zj7k2wm3l"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:house-wifi-duotone" {...props}></Icon>
