<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/lfz9kw67s.css';
import '../../css/j/j4ugrvbks.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="lfz9kw67s"/><path class="j4ugrvbks"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:syringe-injection-contrast" {...props}></Icon>
