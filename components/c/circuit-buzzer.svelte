<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e92y09bxr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e92y09bxr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:circuit-buzzer" {...props}></Icon>
