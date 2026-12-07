<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n1jda_tak.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="n1jda_tak"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:giraffe-behind-barred-fence" {...props}></Icon>
