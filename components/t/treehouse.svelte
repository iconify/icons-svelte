<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/a/almid5aww.css';
import '../../css/j/j8on8ybdy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="almid5aww"/><line x1="3.5" x2="20.5" y1="14.5" y2="14.5"/><path class="j8on8ybdy"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:treehouse" {...props}></Icon>
