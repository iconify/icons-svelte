<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/c/cjrz7vb4c.css';
import '../../css/x/x1spcrbuj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="cjrz7vb4c"/><line x1="12" x2="12" y1="3.5" y2="5.5"/><path class="x1spcrbuj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:pomodoro" {...props}></Icon>
