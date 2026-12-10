<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bp331r3zg.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bp331r3zg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:gift-open" {...props}></Icon>
