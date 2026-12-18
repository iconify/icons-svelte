<script>
import Icon from '@iconify/css-svelte';
import '../../css/u/unvkn337p.css';
import '../../css/y/y58lsibug.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="unvkn337p"/><path class="y58lsibug"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:vision-pro-duo-solid" {...props}></Icon>
