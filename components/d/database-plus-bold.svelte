<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g9k0awbxa.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="g9k0awbxa"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:database-plus-bold" {...props}></Icon>
