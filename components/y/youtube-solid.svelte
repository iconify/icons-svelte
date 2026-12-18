<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/y5kcwo2rp.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="y5kcwo2rp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:youtube-solid" {...props}></Icon>
