<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cuyn6tgcc.css';
import '../../css/b/b5m_2n_0b.css';
import '../../css/e/el5vrdb0r.css';
import '../../css/m/mm675rbno.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="b5m_2n_0b"/><path class="el5vrdb0r"/><path class="mm675rbno"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:danger-outline" {...props}></Icon>
