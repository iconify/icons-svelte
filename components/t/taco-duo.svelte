<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/m/mjlwyub8f.css';
import '../../css/a/anwjrl8_e.css';
import '../../css/s/seyjgb31m.css';
import '../../css/i/ivjl83b6e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="mjlwyub8f"/><path class="anwjrl8_e"/><path class="seyjgb31m wm-a"/><path class="ivjl83b6e"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:taco-duo" {...props}></Icon>
