<script>
import Icon from '@iconify/css-svelte';
import '../../css/o/oh79-hbvc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="oh79-hbvc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:rider-logo" {...props}></Icon>
