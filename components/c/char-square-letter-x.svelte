<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/ku8vd2fgi.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ku8vd2fgi"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-square-letter-x" {...props}></Icon>
