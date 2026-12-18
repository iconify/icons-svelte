<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/h4zl3gp8k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="h4zl3gp8k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:award-medal-solid" {...props}></Icon>
