<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hx41fkbyt.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hx41fkbyt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:bell-check" {...props}></Icon>
