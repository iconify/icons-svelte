<script>
import Icon from '@iconify/css-svelte';
import '../../css/j/j8fjl5unq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="j8fjl5unq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="meteor-icons:turn-up-right" {...props}></Icon>
