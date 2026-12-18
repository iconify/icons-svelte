<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/o/o2s9fgtrk.css';
import '../../css/m/mdkdy8iqk.css';
import '../../css/a/ax358nb-b.css';
import '../../css/e/e0t-cobio.css';
import '../../css/s/s16ea2bka.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="o2s9fgtrk"/><path class="mdkdy8iqk"/><path class="ax358nb-b"/><path class="e0t-cobio"/><path class="s16ea2bka"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:masks" {...props}></Icon>
