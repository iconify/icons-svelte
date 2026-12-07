<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/rvmd01jts.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="rvmd01jts"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:bison-behind-barred-fence" {...props}></Icon>
