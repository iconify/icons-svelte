<script>
import Icon from '@iconify/css-svelte';
import '../../css/t/txb-v0b0l.css';
import '../../css/b/b8jddzv8o.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="txb-v0b0l"/><path class="b8jddzv8o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:chevron-right-contrast" {...props}></Icon>
