<script>
import Icon from '@iconify/css-svelte';
import '../../css/l/ln8xtqb9a.css';
import '../../css/e/eyg7d7b1m.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="ln8xtqb9a"/><path class="eyg7d7b1m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:bug-x-filled" {...props}></Icon>
