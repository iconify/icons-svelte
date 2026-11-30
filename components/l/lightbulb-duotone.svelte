<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/e/e3qeu6e-l.css';
import '../../css/v/v50hgrbqv.css';
import '../../css/x/x3sflacnk.css';
import '../../css/a/a3r83ly1q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="e3qeu6e-l"/><path class="v50hgrbqv"/><path class="x3sflacnk"/><path class="a3r83ly1q"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:lightbulb-duotone" {...props}></Icon>
