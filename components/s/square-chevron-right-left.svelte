<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hh78iub7u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hh78iub7u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:square-chevron-right-left" {...props}></Icon>
