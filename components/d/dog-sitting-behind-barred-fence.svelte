<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/jpyhyykyr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="jpyhyykyr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:dog-sitting-behind-barred-fence" {...props}></Icon>
