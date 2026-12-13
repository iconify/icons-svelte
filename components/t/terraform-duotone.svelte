<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/cp20acb-i.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cp20acb-i primary"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconaut:terraform-duotone" {...props}></Icon>
