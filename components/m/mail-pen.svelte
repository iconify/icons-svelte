<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/a/a_uofzdcb.css';
import '../../css/z/zxdowibgx.css';
import '../../css/p/pbpibubwm.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="a_uofzdcb"/><path class="zxdowibgx"/><path class="pbpibubwm"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:mail-pen" {...props}></Icon>
