<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gkn0q9-af.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gkn0q9-af"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:letter-c" {...props}></Icon>
