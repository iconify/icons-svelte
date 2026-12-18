<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/thfjl4bed.css';
import '../../css/b/bkl55ky-a.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="thfjl4bed"/><path class="bkl55ky-a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:chevron-up-contrast" {...props}></Icon>
