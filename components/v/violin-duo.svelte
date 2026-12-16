<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/i/ioufxnypm.css';
import '../../css/j/jwn34sbzx.css';
import '../../css/h/hkcj5-bst.css';
import '../../css/t/tw63fvbkj.css';
import '../../css/s/srzbuubgt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ioufxnypm"/><path class="jwn34sbzx wm-a"/><path class="hkcj5-bst wm-a"/><path class="tw63fvbkj"/><path class="srzbuubgt wm-a"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:violin-duo" {...props}></Icon>
