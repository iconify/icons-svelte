<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/f73ak9oyu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f73ak9oyu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:tax-filled" {...props}></Icon>
