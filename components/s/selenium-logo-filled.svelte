<script>
import Icon from '@iconify/css-svelte';
import '../../css/f/ftkgx38fe.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ftkgx38fe"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:selenium-logo-filled" {...props}></Icon>
