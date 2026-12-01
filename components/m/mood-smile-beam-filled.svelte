<script>
import Icon from '@iconify/css-svelte';
import '../../css/i/iuzh0ngot.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="iuzh0ngot"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:mood-smile-beam-filled" {...props}></Icon>
