<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/g23jr4bum.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="g23jr4bum"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:char-circle-number-1" {...props}></Icon>
