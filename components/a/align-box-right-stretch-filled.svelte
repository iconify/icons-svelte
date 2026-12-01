<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lh7hmebeo.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lh7hmebeo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:align-box-right-stretch-filled" {...props}></Icon>
