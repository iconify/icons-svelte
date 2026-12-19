<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g3xk8pgsd.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g3xk8pgsd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-circle-number-angular-3" {...props}></Icon>
