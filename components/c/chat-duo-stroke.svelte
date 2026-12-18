<script>
import Icon from '@iconify/css-svelte';
import '../../css/e/e8i4k9jjt.css';
import '../../css/i/iujhwzeon.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e8i4k9jjt"/><path class="iujhwzeon"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:chat-duo-stroke" {...props}></Icon>
