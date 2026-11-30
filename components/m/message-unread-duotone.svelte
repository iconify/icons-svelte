<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/u/ujtdavhek.css';
import '../../css/s/s5eb9p0ha.css';
import '../../css/r/r4kvuacrx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ujtdavhek"/><path class="s5eb9p0ha"/><path class="r4kvuacrx"/><path class="s5eb9p0ha"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:message-unread-duotone" {...props}></Icon>
