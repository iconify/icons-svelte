<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mg1znrc7s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mg1znrc7s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:window-link" {...props}></Icon>
