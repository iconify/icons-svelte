<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xn5eo9bqs.css';
import '../../css/t/trz6y5bde.css';
import '../../css/c/cax1m_7rs.css';
import '../../css/m/mmjy0wr0o.css';
import '../../css/j/j_3q9vb8o.css';
import '../../css/b/b76xuvbhn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="xn5eo9bqs"><path class="trz6y5bde"/><path class="cax1m_7rs"/><path class="mmjy0wr0o"/><path class="j_3q9vb8o"/><path class="b76xuvbhn"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="matita:beer" {...props}></Icon>
