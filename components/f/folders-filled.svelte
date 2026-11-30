<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/p/pdkkti-gn.css';
import '../../css/y/yxz1-5b4p.css';
import '../../css/x/x7xjjq43t.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="pdkkti-gn"/><path class="yxz1-5b4p"/><path class="x7xjjq43t"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:folders-filled" {...props}></Icon>
