<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/uksmgacvn.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="uksmgacvn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:chai-logo" {...props}></Icon>
