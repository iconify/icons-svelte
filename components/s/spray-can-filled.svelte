<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/n5i5n8bfa.css';
import '../../css/i/i3plw6b9j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="n5i5n8bfa"/><path class="i3plw6b9j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:spray-can-filled" {...props}></Icon>
