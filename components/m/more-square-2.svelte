<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h01tyzbfu.css';
import '../../css/p/pxe4qjbcu.css';
import '../../css/p/px9pbkbkm.css';
import '../../css/o/obrziz0gj.css';
import '../../css/p/p6q_u-fxz.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="h01tyzbfu"><path class="pxe4qjbcu"/><path class="px9pbkbkm"/><path class="obrziz0gj"/><path class="p6q_u-fxz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:more-square-2" {...props}></Icon>
