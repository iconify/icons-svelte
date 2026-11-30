<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/o/o_13kdmbd.css';
import '../../css/n/ng1cnymaq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="o_13kdmbd"/><path class="o_13kdmbd"/><path class="ng1cnymaq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:check-circle-duotone" {...props}></Icon>
