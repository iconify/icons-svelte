<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/iu12ypbue.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="iu12ypbue"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:bruno-logo" {...props}></Icon>
