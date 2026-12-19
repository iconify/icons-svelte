<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/josmm4nce.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="josmm4nce"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:battery-2-error-2" {...props}></Icon>
