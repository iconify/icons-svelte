<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/co9wvm0rr.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="co9wvm0rr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:codeceptjs-logo" {...props}></Icon>
