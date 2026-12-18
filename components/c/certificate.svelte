<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/o/od9ozxo2q.css';
import '../../css/f/f64h1kbgb.css';
import '../../css/p/py7j7n0mq.css';
import '../../css/e/e12zghb2l.css';
import '../../css/b/b54itqbfk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="od9ozxo2q"/><path class="f64h1kbgb"/><path class="py7j7n0mq"/><path class="e12zghb2l"/><path class="b54itqbfk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:certificate" {...props}></Icon>
