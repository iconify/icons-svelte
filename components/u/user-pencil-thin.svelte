<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n-6cpyilk.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="n-6cpyilk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:user-pencil-thin" {...props}></Icon>
