<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/k/kbcvvruvb.css';
import '../../css/r/rypsmrbpw.css';
import '../../css/t/t3n57aazz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="kbcvvruvb"/><path class="rypsmrbpw"/><path class="t3n57aazz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:folder-box" {...props}></Icon>
