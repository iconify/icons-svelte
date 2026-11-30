<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hjj_e2bvp.css';
import '../../css/d/dm9erwber.css';
import '../../css/f/f1gkwmk7u.css';
import '../../css/n/na9erwb9g.css';
import '../../css/n/ny1ap76hj.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="hjj_e2bvp"/><path class="dm9erwber"/><path class="f1gkwmk7u"/><path class="na9erwb9g"/><path class="ny1ap76hj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:printer-x" {...props}></Icon>
