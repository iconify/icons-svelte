<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/h/hk4moi0kp.css';
import '../../css/g/gr78ypwvp.css';
import '../../css/n/n9id0jb4g.css';
import '../../css/c/cbb8zsism.css';
import '../../css/l/lf9f6oboe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="hk4moi0kp"/><line x1="10.5" x2="10.5" y1="7" y2="10"/><path class="gr78ypwvp"/><rect class="n9id0jb4g"/><circle class="cbb8zsism"/><circle class="lf9f6oboe"/><line x1="10.5" x2="13.5" y1="18.75" y2="18.75"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="nodo:cash-register" {...props}></Icon>
