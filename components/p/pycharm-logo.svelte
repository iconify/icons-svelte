<script>
import Icon from '@iconify/css-svelte';
import '../../css/s/s543dk2em.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="s543dk2em"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:pycharm-logo" {...props}></Icon>
