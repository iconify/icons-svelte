<script>
import Icon from '@iconify/css-svelte';
import '../../css/r/r9nfg8b3o.css';
import '../../css/e/eiv5-dcvu.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r9nfg8b3o"/><path class="eiv5-dcvu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:chevron-big-up-contrast" {...props}></Icon>
