<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h56n1rk2a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="h56n1rk2a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:exclamation-mark" {...props}></Icon>
