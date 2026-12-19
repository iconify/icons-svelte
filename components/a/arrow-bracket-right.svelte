<script>
import Icon from '@iconify/css-svelte';
import '../../css/a/ah_zb15cy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ah_zb15cy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:arrow-bracket-right" {...props}></Icon>
