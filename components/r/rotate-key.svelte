<script>
import Icon from '@iconify/css-svelte';
import '../../css/h/hg3lv7bvw.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hg3lv7bvw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="tabler:rotate-key" {...props}></Icon>
