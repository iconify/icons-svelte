<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hntgybcog.css';
import '../../css/u/u4iza-btn.css';
import '../../css/k/ka8o7eohp.css';
import '../../css/e/efyougp5y.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="u4iza-btn"/><rect class="ka8o7eohp"/><path class="efyougp5y"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="siunta:printer-label" {...props}></Icon>
