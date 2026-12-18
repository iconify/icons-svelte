<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/o/o1ggwzbvo.css';
import '../../css/s/seobvyb4q.css';
import '../../css/v/vvc-0gm3n.css';
import '../../css/a/am7e-zb7u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="o1ggwzbvo"/><circle class="seobvyb4q"/><line x1="5.5" x2="18" y1="10.5" y2="10.5"/><line x1="11.5" x2="11.5" y1="6" y2="10.5"/><path class="vvc-0gm3n"/><path class="am7e-zb7u"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:car-clock" {...props}></Icon>
