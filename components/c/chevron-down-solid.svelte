<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nkp-58b8l.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nkp-58b8l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:chevron-down-solid" {...props}></Icon>
