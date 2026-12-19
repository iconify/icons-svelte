<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/odajn-h8u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="odajn-h8u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:more-bold" {...props}></Icon>
