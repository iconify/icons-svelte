<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/ax27g9kyy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ax27g9kyy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vadivam:user-round-question-mark" {...props}></Icon>
