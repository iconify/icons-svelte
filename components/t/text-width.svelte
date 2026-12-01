<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/g/ggs_asblz.css';
import '../../css/p/p7y8-cmci.css';
import '../../css/f/flp5aznwg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ggs_asblz"/><path class="p7y8-cmci"/><path class="flp5aznwg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:text-width" {...props}></Icon>
