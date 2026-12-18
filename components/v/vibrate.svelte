<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/o/o8es4acng.css';
import '../../css/a/an-gm5b8o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="o8es4acng"/><line x1="10.75" x2="13.25" y1="17.25" y2="17.25"/><path class="an-gm5b8o"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:vibrate" {...props}></Icon>
