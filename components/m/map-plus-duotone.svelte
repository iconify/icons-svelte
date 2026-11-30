<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/q/qbh68gp8h.css';
import '../../css/c/cor5thp5x.css';
import '../../css/q/q2srb6b1h.css';
import '../../css/e/e68h271iz.css';
import '../../css/o/ogac021hk.css';
import '../../css/i/is9e_0bzo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="qbh68gp8h"/><path class="cor5thp5x"/><path class="q2srb6b1h"/><path class="e68h271iz"/><path class="ogac021hk"/><path class="is9e_0bzo"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:map-plus-duotone" {...props}></Icon>
