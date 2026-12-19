<script>
import Icon from '@iconify/css-svelte';
import '../../css/b/bg3cs-njy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bg3cs-njy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:replay-2" {...props}></Icon>
