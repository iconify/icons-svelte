<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/w/w8s5smbbx.css';
import '../../css/y/y4f5cjt7t.css';
import '../../css/z/zll8bccxy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="w8s5smbbx"/><path class="y4f5cjt7t"/><path class="zll8bccxy"/><path class="w8s5smbbx"/><path class="y4f5cjt7t"/><path class="zll8bccxy"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:layout-panel-left-duotone" {...props}></Icon>
