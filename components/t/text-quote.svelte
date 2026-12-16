<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y_9su_a4w.css';
import '../../css/c/cp75sqb6p.css';
import '../../css/j/jd70-wbzh.css';
import '../../css/t/tylv9rptk.css';
import '../../css/s/slm-2rs1e.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wm-shadow y_9su_a4w"/><path class="cp75sqb6p wm-k"/><path class="jd70-wbzh wm-k"/><path class="tylv9rptk wm-a"/><path class="slm-2rs1e wm-a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="withicons-pastel:text-quote" {...props}></Icon>
