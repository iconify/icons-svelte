<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gnfamx88k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="gnfamx88k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:bear-behind-barred-fence" {...props}></Icon>
