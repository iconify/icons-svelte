<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/u/ukc13_t1f.css';
import '../../css/h/hp6iqmbcw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="ukc13_t1f"/><line x1="15.5" x2="20.5" y1="15.5" y2="20.5"/><path class="hp6iqmbcw"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:find-replace" {...props}></Icon>
