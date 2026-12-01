<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wyhdjcbuk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wyhdjcbuk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:volume-4-filled" {...props}></Icon>
