<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/i/iv34hpbqf.css';
import '../../css/s/sm1f0acmo.css';
import '../../css/i/ikue9ebiw.css';
import '../../css/r/ribw8dbrl.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="iv34hpbqf"/><path class="sm1f0acmo"/><path class="ikue9ebiw"/><path class="ribw8dbrl"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:circle-arrow-out-down-right-duotone" {...props}></Icon>
