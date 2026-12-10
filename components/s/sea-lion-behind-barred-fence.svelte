<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/civ-gcbcv.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="civ-gcbcv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:sea-lion-behind-barred-fence" {...props}></Icon>
