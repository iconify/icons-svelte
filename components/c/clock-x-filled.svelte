<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/w2_x3qbgd.css';
import '../../css/h/hiszw8brf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="w2_x3qbgd"/><path class="hiszw8brf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="lucide-extended:clock-x-filled" {...props}></Icon>
