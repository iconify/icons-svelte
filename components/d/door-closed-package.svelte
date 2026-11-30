<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/dt0cm9dhy.css';
import '../../css/m/mqli1vsiw.css';
import '../../css/o/owygvpbcl.css';
import '../../css/l/le70xybxq.css';
import '../../css/w/w86mmpmor.css';
import '../../css/i/iapw0jb5p.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="mqli1vsiw"/><path class="owygvpbcl"/><path class="le70xybxq"/><path class="w86mmpmor"/><path class="iapw0jb5p"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:door-closed-package" {...props}></Icon>
