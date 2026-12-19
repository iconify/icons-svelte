<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cj7wjh3ry.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cj7wjh3ry"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:phone-call" {...props}></Icon>
