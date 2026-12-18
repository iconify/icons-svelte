<script>
import Icon from '@iconify/css-svelte';
import '../../css/p/p6gqiib9w.css';
import '../../css/b/bnz11jbei.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="p6gqiib9w"/><path class="bnz11jbei"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pikaicons:github-contrast" {...props}></Icon>
