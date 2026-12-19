<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yjgohhf1s.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yjgohhf1s"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:circle-hurricane" {...props}></Icon>
