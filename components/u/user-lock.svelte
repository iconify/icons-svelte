<script>
import Icon from '@iconify/css-svelte';
import '../../css/q/qtn1s4e8b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qtn1s4e8b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:user-lock" {...props}></Icon>
