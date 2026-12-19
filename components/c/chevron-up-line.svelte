<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/je8k9dsoc.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="je8k9dsoc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:chevron-up-line" {...props}></Icon>
