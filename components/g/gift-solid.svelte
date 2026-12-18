<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/aib362b3g.css';
import '../../css/t/twijcfbbu.css';
import '../../css/q/q7w01z_om.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="aib362b3g"/><path class="twijcfbbu"/><path class="q7w01z_om"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:gift-solid" {...props}></Icon>
