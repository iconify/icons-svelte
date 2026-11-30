<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/y/y7mp_ib2d.css';
import '../../css/a/avvilnbqt.css';
import '../../css/e/ekpv52oqp.css';
import '../../css/h/hk2zh7r9h.css';
import '../../css/d/du3lp9jdq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="y7mp_ib2d"/><path class="avvilnbqt"/><path class="ekpv52oqp"/><path class="hk2zh7r9h"/><path class="avvilnbqt"/><path class="du3lp9jdq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:paintbrush-vertical-duotone" {...props}></Icon>
