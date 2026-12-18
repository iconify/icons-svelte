<script>
import Icon from '@iconify/css-svelte';
import '../../css/k/kzkeiebur.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="kzkeiebur"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="biskit:chevron-right-small" {...props}></Icon>
