<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/a_8w5rbrr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="a_8w5rbrr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:assemblyscript-logo" {...props}></Icon>
