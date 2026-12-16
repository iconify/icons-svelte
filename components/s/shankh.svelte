<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/d/dsh5kxbnw.css';
import '../../css/z/zgdmwf9gf.css';
import '../../css/h/hu6jjld8g.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="dsh5kxbnw"/><path class="zgdmwf9gf"/><path class="hu6jjld8g wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:shankh" {...props}></Icon>
