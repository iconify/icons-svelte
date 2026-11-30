<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/o/o0dqc9buy.css';
import '../../css/v/vjlwd2byl.css';
import '../../css/z/z2lxf4pjg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="o0dqc9buy"/><path class="vjlwd2byl"/><path class="z2lxf4pjg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:paper-bag-duotone" {...props}></Icon>
