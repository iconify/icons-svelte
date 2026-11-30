<script>
import Icon from '@iconify/css-svelte';
import '../../css/n/nb3_wn-9j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="nb3_wn-9j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="kineticons:trello-logo-filled" {...props}></Icon>
