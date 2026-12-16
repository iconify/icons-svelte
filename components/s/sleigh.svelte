<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/b-puowbze.css';
import '../../css/g/gxsbi2bur.css';
import '../../css/f/f_2bde1jq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="b-puowbze wm-k"/><path class="gxsbi2bur wm-k"/><path class="f_2bde1jq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons:sleigh" {...props}></Icon>
